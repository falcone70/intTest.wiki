using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace ExceptionHandlingDemo
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {

        }

        private void button1_Click(object sender, EventArgs e)
        {
            try
            {
                label2.Text = int.Parse(textBox1.Text).ToString();
                label3.Text = ("Your conversion was successful");
                label2.Visible = false;
                label3.Visible = true;
            }
            catch (FormatException a)
            {
                label2.Visible = false;
                label3.Visible = true;
                label3.Text = a.Message;
            }
         }

    }
}
